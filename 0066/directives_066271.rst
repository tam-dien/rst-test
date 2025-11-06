.. file-id: 66271
.. generated: 2025-11-06T03:45:13.799711Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_19.png
    :align: center
    :width: 480px

    Demo figure.
.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_21.png
    :align: left
    :width: 480px

    Demo figure.
.. figure:: /images/fig_63.png
    :align: left
    :width: 240px

    Test only.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. figure:: /images/fig_66.png
    :align: left
    :width: 240px

    Test only.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 10

.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.

.. separator: 6

.. code-block:: text

    console.log("hello")

.. separator: 1

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_75.png
    :align: right
    :width: 240px

    Performance case.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 7

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }

.. separator: 6

.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 120px
