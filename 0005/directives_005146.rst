.. file-id: 5146
.. generated: 2025-11-06T03:45:01.895826Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 480px
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. figure:: /images/fig_70.png
    :align: right
    :width: 75%

    Sample caption.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 75%
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_63.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. figure:: /images/fig_99.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. code-block:: yaml

    key: value
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: json

    { "k": "v" }
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. note::

    Curabitur sodales ligula in libero.

.. separator: 4

.. admonition:: Important

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 480px
.. code-block:: yaml

    key: value

.. separator: 3

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 120px

.. separator: 2

.. code-block:: yaml

    key: value
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: rust

    fn main() { println!("hello"); }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. figure:: /images/fig_81.png
    :align: left
    :width: 240px

    Test only.
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 50%
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 120px
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 240px
