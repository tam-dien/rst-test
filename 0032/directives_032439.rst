.. file-id: 32439
.. generated: 2025-11-06T03:45:06.942889Z

Directive Stress Suite
======================

.. note::

    Fusce nec tellus sed augue semper porta.

.. separator: 1

.. figure:: /images/fig_40.png
    :align: center
    :width: 75%

    Test only.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python

    print('hello')
.. code-block:: yaml

    key: value
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_89.png
    :align: left
    :width: 120px

    Demo figure.
.. figure:: /images/fig_19.png
    :align: left
    :width: 50%

    Test only.

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")
.. note::

    Fusce nec tellus sed augue semper porta.

.. separator: 9

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello

.. separator: 10

.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_91.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/fig_60.png
    :align: right
    :width: 480px

    Performance case.
.. code-block:: rust

    fn main() { println!("hello"); }
