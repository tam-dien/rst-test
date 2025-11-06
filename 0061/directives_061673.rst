.. file-id: 61673
.. generated: 2025-11-06T03:45:12.649124Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')

.. separator: 4

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_29.png
    :align: left
    :width: 480px

    Demo figure.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 240px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 480px
.. figure:: /images/fig_66.png
    :align: right
    :width: 480px

    Performance case.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_82.png
    :align: right
    :width: 480px

    Test only.
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 120px
.. figure:: /images/fig_41.png
    :align: right
    :width: 50%

    Performance case.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value

.. separator: 6

.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_81.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.

.. separator: 1

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_70.png
    :align: left
    :width: 240px

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 2

.. figure:: /images/fig_65.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 240px
.. no_such::
    option1: value
   bad_indent_option: oops

