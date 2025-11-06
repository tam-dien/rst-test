.. file-id: 60884
.. generated: 2025-11-06T03:45:12.418080Z

Directive Stress Suite
======================

.. code-block:: json

    { "k": "v" }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 8

.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.

.. separator: 2

.. code-block:: bash

    echo hello
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. image:: /images/example_3.png
    :alt: icon
    :align: center
    :width: 480px
.. code-block:: bash

    echo hello
.. figure:: /images/fig_87.png
    :align: left
    :width: 480px

    Test only.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: text

    console.log("hello")

.. separator: 9

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: bash

    echo hello

.. separator: 2

.. figure:: /images/fig_10.png
    :align: left
    :width: 480px

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_50.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_87.png
    :align: left
    :width: 50%

    Sample caption.
.. code-block:: bash

    echo hello
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_68.png
    :align: right
    :width: 240px

    Sample caption.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. figure:: /images/fig_55.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. note::
